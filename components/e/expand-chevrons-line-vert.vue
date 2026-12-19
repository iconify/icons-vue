<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bpow5spjk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bpow5spjk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:expand-chevrons-line-vert" /></template>
