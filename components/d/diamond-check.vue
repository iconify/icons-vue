<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qdm-t9qog.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qdm-t9qog"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:diamond-check" /></template>
