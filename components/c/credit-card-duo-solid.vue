<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kbdpb2-ln.css';
import '../../css/e/e0agzo0rg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kbdpb2-ln"/><path class="e0agzo0rg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:credit-card-duo-solid" /></template>
