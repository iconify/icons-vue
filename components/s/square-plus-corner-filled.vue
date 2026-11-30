<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c2h1yqjpr.css';
import '../../css/q/qb2gh7q5f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c2h1yqjpr"/><path class="qb2gh7q5f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:square-plus-corner-filled" /></template>
