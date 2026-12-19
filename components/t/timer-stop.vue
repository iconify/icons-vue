<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ilj16jbuv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ilj16jbuv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:timer-stop" /></template>
