<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hkhfkulpd.css';
import '../../css/q/qx62ifapo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hkhfkulpd"/><path class="qx62ifapo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:crypto-currency-solana-duo-stroke" /></template>
