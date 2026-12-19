<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fv2m6x30b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fv2m6x30b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:incident-response-service" /></template>
