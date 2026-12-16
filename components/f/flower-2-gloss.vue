<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pqxta68nv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pqxta68nv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:flower-2-gloss" /></template>
