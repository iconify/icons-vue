<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h9yi3fb-d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h9yi3fb-d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:messenger-bold" /></template>
