<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ie1fwcbtn.css';
import '../../css/a/ab-lpcrdx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ie1fwcbtn"/><path class="ab-lpcrdx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:flag-contrast" /></template>
