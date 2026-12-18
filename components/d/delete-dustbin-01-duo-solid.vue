<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/ry9id9a-l.css';
import '../../css/o/oit9lybpd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ry9id9a-l"/><path class="oit9lybpd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:delete-dustbin-01-duo-solid" /></template>
