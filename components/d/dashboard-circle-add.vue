<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hgj9bpbaj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hgj9bpbaj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="hugeicons:dashboard-circle-add" /></template>
