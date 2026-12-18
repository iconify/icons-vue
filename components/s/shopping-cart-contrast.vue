<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qwwgusctl.css';
import '../../css/h/ha-r35bax.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qwwgusctl"/><path class="ha-r35bax"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:shopping-cart-contrast" /></template>
