<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/ns619h_ns.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ns619h_ns"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:cpu-2" /></template>
