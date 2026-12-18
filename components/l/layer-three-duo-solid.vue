<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uuyz62ccv.css';
import '../../css/b/b0l5yx2ie.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uuyz62ccv"/><path class="b0l5yx2ie"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:layer-three-duo-solid" /></template>
