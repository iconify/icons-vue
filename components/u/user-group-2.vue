<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hss94lbpa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hss94lbpa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:user-group-2" /></template>
