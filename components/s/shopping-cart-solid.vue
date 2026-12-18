<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zb9zubt2z.css';
import '../../css/m/m2dscqbnj.css';
import '../../css/c/ca0txygcm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zb9zubt2z"/><path class="m2dscqbnj"/><path class="ca0txygcm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:shopping-cart-solid" /></template>
