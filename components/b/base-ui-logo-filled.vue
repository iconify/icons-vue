<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lj24oxbqm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lj24oxbqm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:base-ui-logo-filled" /></template>
