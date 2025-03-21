## firestoreのDB構成

- users
    - user_id
        - decks
            
            > ユーザーのデッキ情報
            ex. users/user_id/decks/deck1
            > 
            - deck_id
        - owned_cards
            
            > 所持カード
            > 
            - card_id
                - number（所持枚数）
- rooms
    
    > オンライン対戦のルーム情報
    > 
    - room_id
        - gameState
            
            > 試合の進行状況
            > 
        - logs
            
            > 試合のログ
            > 
            
- cards
    
    > 全てのカード情報
    > 
    - card_id
        - name（資格の名前）
        - element（属性_情報/経済/言語）
        - power