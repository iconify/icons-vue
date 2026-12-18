<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z2em80bfo.css';
import '../../css/e/eh4s29bzv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z2em80bfo"/><path class="eh4s29bzv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:server-contrast" /></template>
