<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/efmf1w62o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="efmf1w62o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-bottom-bar-3" /></template>
