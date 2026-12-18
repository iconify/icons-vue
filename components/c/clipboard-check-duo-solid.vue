<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rftd37bmo.css';
import '../../css/c/cw3rrginz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="rftd37bmo"/><path class="cw3rrginz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:clipboard-check-duo-solid" /></template>
