<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oo2yo3tdj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oo2yo3tdj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:triangle-striped-2" /></template>
