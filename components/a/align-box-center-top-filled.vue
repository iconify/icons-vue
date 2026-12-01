<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q09bu0b-m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q09bu0b-m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:align-box-center-top-filled" /></template>
