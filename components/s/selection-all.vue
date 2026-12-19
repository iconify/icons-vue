<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/ttdud0bxg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ttdud0bxg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:selection-all" /></template>
