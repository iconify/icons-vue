<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fi7sul62q.css';
import '../../css/g/gp1-isbqy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fi7sul62q"/><path class="gp1-isbqy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:play-circle" /></template>
