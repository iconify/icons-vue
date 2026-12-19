<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h2bh-11_v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h2bh-11_v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-merge-down-round" /></template>
