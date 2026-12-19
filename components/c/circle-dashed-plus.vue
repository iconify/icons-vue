<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o-675obyn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o-675obyn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-dashed-plus" /></template>
