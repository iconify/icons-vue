<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w3lep68-t.css';
import '../../css/z/z5nvyrbhu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w3lep68-t"/><path class="z5nvyrbhu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:speaker-on-duo-stroke" /></template>
