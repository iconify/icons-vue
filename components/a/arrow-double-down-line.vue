<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bjg7bpk1g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bjg7bpk1g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-double-down-line" /></template>
