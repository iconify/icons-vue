<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rpnn7sbys.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rpnn7sbys"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-rotate-right" /></template>
