<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/umra67bnq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="umra67bnq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:space-horiz" /></template>
