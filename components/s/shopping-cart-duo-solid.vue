<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zr9vd4-ii.css';
import '../../css/m/m77kg4s0w.css';
import '../../css/r/rh-2zr2kf.css';
import '../../css/z/zb9zubt2z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="zr9vd4-ii"><path class="m77kg4s0w"/><path class="rh-2zr2kf"/></g><path class="zb9zubt2z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:shopping-cart-duo-solid" /></template>
