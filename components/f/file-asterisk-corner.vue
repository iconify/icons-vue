<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mkklm69ap.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mkklm69ap"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-asterisk-corner" /></template>
