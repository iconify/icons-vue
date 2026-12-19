<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q345v7bhv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q345v7bhv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:graduation-cap-right" /></template>
