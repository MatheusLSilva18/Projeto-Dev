from collections import deque
import random
import string

# =====================================================================
# 1. ESTRUTURAS DE DADOS DO SISTEMA
# =====================================================================

class ShoppingCartStack:
    """Implementa o carrinho de compras usando o conceito de Pilha (LIFO)."""
    def __init__(self):
        self._items = []
        self._total_price = 0.0  # Armazena o valor somado na memória

    def add_item(self, item):
        self._items.append(item)
        self._total_price += item['price']  # Soma o valor do item adicionado
        print(f"Adicionado ao carrinho: {item['name']}. Total atual do carrinho: R${self._total_price:.2f}")

    def undo_last_action(self):
        if not self.is_empty():
            removed_item = self._items.pop()
            self._total_price -= removed_item['price']  # Subtrai o valor do item removido
            print(f"Desfeito: '{removed_item['name']}' removido. Novo total do carrinho: R${self._total_price:.2f}")
            return removed_item
        print("Carrinho vazio, não há o que desfazer.")
        return None

    def is_empty(self):
        return len(self._items) == 0

    def get_cart_contents(self):
        return list(self._items)

    def get_total_price(self):
        return self._total_price

    def clear(self):
        self._items.clear()
        self._total_price = 0.0

    def display_cart(self):
        if self.is_empty():
            print("O carrinho está vazio.")
            return
        print("\n--- Conteúdo do Carrinho ---")
        for i, item in enumerate(self._items, 1):
            print(f"{i}. {item['name']} (ID: {item['id']}, Preço: R${item['price']:.2f})")
        print(f"** TOTAL ACUMULADO: R${self._total_price:.2f} **")
        print("----------------------------")


class KitchenQueue:
    """Implementa a fila da cozinha usando deque (FIFO)."""
    def __init__(self):
        self._orders = deque()

    def add_order(self, order_id, items, total_paid):
        order = {"order_id": order_id, "items": items, "total": total_paid}
        self._orders.append(order)
        print(f"Pedido {order_id} enviado para a cozinha! [Pago: R${total_paid:.2f}]")

    def process_next_order(self):
        if not self.is_empty():
            next_order = self._orders.popleft()
            item_names = ", ".join([item['name'] for item in next_order['items']])
            print(f"📦 Cozinha Processando -> Pedido {next_order['order_id']}: [{item_names}]")
            return next_order
        print("Fila da cozinha vazia, sem pedidos para processar.")
        return None

    def is_empty(self):
        return len(self._orders) == 0

    def display_queue(self):
        if self.is_empty():
            print("Fila da cozinha está vazia.")
            return
        print("\n--- Fila de Pedidos da Cozinha ---")
        for i, order in enumerate(self._orders, 1):
            item_names = ", ".join([item['name'] for item in order['items']])
            print(f"{i}. Pedido ID: {order['order_id']}, Total: R${order['total']:.2f} | Itens: [{item_names}]")
        print("------------------------------------")


class ProductBST:
    """Árvore Binária de Busca para indexar e ordenar produtos por preço."""
    def __init__(self):
        self.root = None

    def insert(self, product):
        # Implementação interna simplificada para o escopo
        pass


# =====================================================================
# 2. ORQUESTRAÇÃO E SISTEMA DE PAGAMENTO
# =====================================================================

class DeliverySystem:
    def __init__(self, menu_items):
        self.menu_dict = {item['id']: item for item in menu_items}
        self.shopping_cart = ShoppingCartStack()
        self.kitchen_queue = KitchenQueue()
        self.order_counter = 1

    def generate_random_pix(self):
        """Gera uma sequência aleatória simulando uma chave Pix Copia e Cola."""
        chars = string.ascii_letters + string.digits
        random_string = ''.join(random.choice(chars) for _ in range(32))
        return f"00020101021226870014br.gov.bcb.pix2565{random_string}"

    def process_payment(self, total_value):
        """Gerencia as formas de pagamento solicitadas."""
        print(f"\n--- TELA DE PAGAMENTO ---")
        print(f"Valor Total do Pedido: R${total_value:.2f}")
        print("1. Pagar via PIX")
        print("2. Pagar via Cartão de Crédito")
        print("3. Pagar via Cartão de Débito")
        print("0. Cancelar Pagamento")
        
        opcao = input("Selecione a forma de pagamento: ").strip()
        
        if opcao == '1':
            print("\nGerando Código Pix Copia e Cola...")
            pix_code = self.generate_random_pix()
            print(f"\n🔑 CHAVE PIX GERADA:\n{pix_code}\n")
            input("Após efetuar o pagamento no seu banco, pressione ENTER para confirmar...")
            print("✅ Pagamento PIX aprovado com sucesso!")
            return True
            
        elif opcao in ['2', '3']:
            print("\n💳 ATENÇÃO CLIENTE:")
            print(">> Por favor, dirija-se ao CAIXA AO LADO para realizar o pagamento na maquininha. <<")
            confirmacao = input("O operador do caixa confirmou o pagamento? (S/N): ").strip().upper()
            if confirmacao == 'S':
                print("✅ Pagamento em cartão confirmado pelo caixa!")
                return True
            else:
                print("❌ Pagamento não foi efetuado.")
                return False
                
        else:
            print("❌ Operação de pagamento cancelada ou inválida.")
            return False

    def display_menu(self):
        print("\n--- Cardápio Disponível ---")
        for item_id, item in self.menu_dict.items():
            print(f"[{item_id}] {item['name'].ljust(20)} - R${item['price']:.2f}")

    def run_cli(self):
        while True:
            print("\n--- MOTOR DELIVERY CLI ---")
            print("1. [Cliente] Ver Cardápio e Buscar Item")
            print("2. [Cliente] Adicionar Item ao Carrinho")
            print("3. [Cliente] Desfazer Último Item do Carrinho")
            print("4. [Cliente] Finalizar Pedido e Pagar")
            print("5. [Cozinha] Processar/Despachar Próximo Pedido")
            print("0. Sair do Programa")
            print("----------------------------")
            
            choice = input("Escolha uma opção: ").strip()

            if choice == '1':
                self.display_menu()
                item_id = input("\nDigite o ID do item para buscar (ou ENTER para voltar): ").strip().upper()
                if item_id:
                    item = self.menu_dict.get(item_id)
                    if item:
                        print(f"👉 Encontrado: {item['name']} - R${item['price']:.2f}")
                    else:
                        print("❌ Item não encontrado.")

            elif choice == '2':
                self.display_menu()
                item_id = input("\nDigite o ID do item para adicionar ao carrinho: ").strip().upper()
                item = self.menu_dict.get(item_id)
                if item:
                    self.shopping_cart.add_item(item)
                else:
                    print("❌ Item inválido.")

            elif choice == '3':
                self.shopping_cart.undo_last_action()

            elif choice == '4':
                cart_contents = self.shopping_cart.get_cart_contents()
                total_value = self.shopping_cart.get_total_price()
                
                if not cart_contents:
                    print("⚠️ Seu carrinho está vazio. Adicione itens antes de finalizar.")
                    continue
                
                # Fluxo de pagamento injetado aqui
                if self.process_payment(total_value):
                    order_id = f"ORD{self.order_counter:03d}"
                    # Envia o pedido pago para a fila da cozinha
                    self.kitchen_queue.add_order(order_id, cart_contents, total_value)
                    self.shopping_cart.clear()
                    self.order_counter += 1
                else:
                    print("⚠️ Pedido retido. Conclua o pagamento para enviar à cozinha.")

            elif choice == '5':
                self.kitchen_queue.process_next_order()

            elif choice == '0':
                print("Encerrando o sistema. Até mais!")
                break
            else:
                print("❌ Opção inválida.")


# =====================================================================
# 3. EXECUÇÃO DO SISTEMA
# =====================================================================
if __name__ == "__main__":
    menu_data = [
        {"id": "P001", "name": "Pizza Margherita", "price": 45.00},
        {"id": "P002", "name": "Lasanha Bolonhesa", "price": 55.00},
        {"id": "P003", "name": "Salada Caesar", "price": 30.00},
        {"id": "P004", "name": "Refrigerante", "price": 8.00},
        {"id": "P005", "name": "Suco de Laranja", "price": 12.00}
    ]

    sistema = DeliverySystem(menu_data)
    sistema.run_cli()
