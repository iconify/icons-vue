<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xik_ni-9n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xik_ni-9n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:cursor" /></template>
