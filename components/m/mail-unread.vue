<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/xd5kflbch.css';
import '../../css/g/ger_gdbcc.css';
import '../../css/x/x-258nbhs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="xd5kflbch"/><path class="ger_gdbcc"/><path class="x-258nbhs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:mail-unread" /></template>
