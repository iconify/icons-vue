<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ugslagb6c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ugslagb6c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:cloud-lock" /></template>
