<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pbqbu098u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pbqbu098u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bezier-ease" /></template>
