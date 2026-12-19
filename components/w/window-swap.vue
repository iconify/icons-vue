<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fqkrdvs0s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fqkrdvs0s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:window-swap" /></template>
