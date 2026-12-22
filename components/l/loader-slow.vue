<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xpua55bmm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xpua55bmm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:loader-slow" /></template>
