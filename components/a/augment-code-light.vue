<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w07avqqln.css';
import '../../css/t/tp1lwkbxq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="w07avqqln"/><path class="tp1lwkbxq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:augment-code-light" /></template>
