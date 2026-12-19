<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gc9n-gf3n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gc9n-gf3n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bank" /></template>
