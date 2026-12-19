<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kjr9p2bqe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kjr9p2bqe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:menu-11" /></template>
