<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nh0tz-wqv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nh0tz-wqv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:alien" /></template>
