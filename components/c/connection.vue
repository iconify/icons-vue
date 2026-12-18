<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xovj4q3oa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xovj4q3oa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:connection" /></template>
