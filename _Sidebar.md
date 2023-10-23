func application(_ app: UIApplication, open url: URL, options: [UIApplication.OpenURLOptionsKey : Any] = [:]) -> Bool {
        let testStr = "mtoong://travel-wallet.com/pay/history"
        if let url = URL(string: testStr) {
            deeplinkCoordinator.handleURL(url, object: ["transferType":"CHARGE",
                                                        "recordId": "v1_15046"])
        }

//        deeplinkCoordinator.handleURL(url)

        return application(app, open: url, sourceApplication: options[UIApplication.OpenURLOptionsKey.sourceApplication] as? String, annotation: "")
    }