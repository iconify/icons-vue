<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/asig6ik6d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="asig6ik6d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:user-check" /></template>
