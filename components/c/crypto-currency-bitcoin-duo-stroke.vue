<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ilg8zst8k.css';
import '../../css/j/jt72c2bga.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ilg8zst8k"/><path class="jt72c2bga"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:crypto-currency-bitcoin-duo-stroke" /></template>
