<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pdxq6uqua.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pdxq6uqua"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-square-dot-corner" /></template>
