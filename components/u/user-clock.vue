<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nrj6p8qat.css';
import '../../css/u/usmgnxbmp.css';
import '../../css/e/elti8xbhv.css';
import '../../css/t/t-u0yzblp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="usmgnxbmp"/><circle class="elti8xbhv"/><circle class="t-u0yzblp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide:user-clock" /></template>
