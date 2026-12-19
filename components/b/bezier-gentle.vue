<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a6e-7qk8b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a6e-7qk8b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bezier-gentle" /></template>
