<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xcc4fpbpw.css';
import '../../css/u/uzjskcbad.css';
import '../../css/d/didmv4rqr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xcc4fpbpw"/><path class="uzjskcbad"/><path class="didmv4rqr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:camera-contrast" /></template>
