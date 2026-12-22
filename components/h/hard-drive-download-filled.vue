<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hg_u039uv.css';
import '../../css/i/i3rhj_rsh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="hg_u039uv"/><path class="i3rhj_rsh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:hard-drive-download-filled" /></template>
