<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x9k3ubboq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x9k3ubboq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:computer-arrow-up-right" /></template>
