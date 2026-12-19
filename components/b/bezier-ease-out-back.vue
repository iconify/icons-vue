<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fra0cjbhe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fra0cjbhe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bezier-ease-out-back" /></template>
