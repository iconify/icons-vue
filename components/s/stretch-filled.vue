<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/f0v7x-1cc.css';
import '../../css/k/kpkdgeezx.css';
import '../../css/s/s4ts7wr7k.css';
import '../../css/b/bzrru1t9n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="f0v7x-1cc"/><path class="kpkdgeezx"/><path class="s4ts7wr7k"/><path class="bzrru1t9n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:stretch-filled" /></template>
