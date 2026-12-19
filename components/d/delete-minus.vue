<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jifxi2bpf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jifxi2bpf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:delete-minus" /></template>
