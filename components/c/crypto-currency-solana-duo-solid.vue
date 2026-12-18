<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r9psgzbtf.css';
import '../../css/z/zsof1lw4z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="r9psgzbtf"/><path class="zsof1lw4z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:crypto-currency-solana-duo-solid" /></template>
