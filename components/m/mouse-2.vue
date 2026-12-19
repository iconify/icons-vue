<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mlm4jqb6j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mlm4jqb6j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:mouse-2" /></template>
