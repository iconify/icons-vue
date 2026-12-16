<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eb75-pbpd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eb75-pbpd wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:beef-gloss" /></template>
