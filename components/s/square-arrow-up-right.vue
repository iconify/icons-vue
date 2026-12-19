<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zubjc75xl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zubjc75xl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-arrow-up-right" /></template>
