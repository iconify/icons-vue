<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bedz4cblk.css';
import '../../css/w/w91pjcb-z.css';
import '../../css/g/gmpt2lbtv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bedz4cblk"/><path class="w91pjcb-z"/><path class="gmpt2lbtv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:storage-bucket" /></template>
