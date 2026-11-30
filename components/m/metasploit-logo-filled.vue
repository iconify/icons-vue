<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/touc41vyl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="touc41vyl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:metasploit-logo-filled" /></template>
