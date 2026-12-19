<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kx9djl7qp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kx9djl7qp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-panel-right" /></template>
