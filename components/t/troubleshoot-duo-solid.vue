<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jnv5uwbcn.css';
import '../../css/d/dhlc37dfg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jnv5uwbcn"/><path class="dhlc37dfg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:troubleshoot-duo-solid" /></template>
