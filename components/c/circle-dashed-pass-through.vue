<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hw01--abh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hw01--abh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-dashed-pass-through" /></template>
