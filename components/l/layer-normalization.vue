<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qf13i7bpg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qf13i7bpg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layer-normalization" /></template>
