<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/evu6wbfri.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="evu6wbfri"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-plus" /></template>
