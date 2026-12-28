<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qpf4dy7jy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qpf4dy7jy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:align-start-horizontal" /></template>
