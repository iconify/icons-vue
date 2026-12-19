<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dk8ulubrw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dk8ulubrw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shield-group" /></template>
