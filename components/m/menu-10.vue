<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vj1cjab0o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vj1cjab0o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:menu-10" /></template>
