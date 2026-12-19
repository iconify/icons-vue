<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qn810ibsv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qn810ibsv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:waves-horiz" /></template>
