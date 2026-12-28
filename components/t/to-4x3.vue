<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n53hu8xtg.css';
import '../../css/n/nrkagxb7z.css';
import '../../css/b/bj3he-b2g.css';
import '../../css/k/kc48zwf1d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="n53hu8xtg"/><path class="nrkagxb7z"/><path class="bj3he-b2g"/><path class="kc48zwf1d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:to-4x3" /></template>
