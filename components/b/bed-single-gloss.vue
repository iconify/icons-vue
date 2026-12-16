<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t81acgyar.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t81acgyar"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:bed-single-gloss" /></template>
