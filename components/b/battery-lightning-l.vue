<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/keq-3qx6g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="keq-3qx6g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:battery-lightning-l" /></template>
