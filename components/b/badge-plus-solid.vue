<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bc-vkom2q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bc-vkom2q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:badge-plus-solid" /></template>
