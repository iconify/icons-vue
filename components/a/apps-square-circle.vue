<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lyq74-cll.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lyq74-cll"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:apps-square-circle" /></template>
