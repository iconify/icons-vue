<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l1sir3bqc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l1sir3bqc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:lamp-floor" /></template>
