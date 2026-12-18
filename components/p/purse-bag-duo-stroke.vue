<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ubtv0acof.css';
import '../../css/v/villgb22d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ubtv0acof"/><path class="villgb22d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:purse-bag-duo-stroke" /></template>
