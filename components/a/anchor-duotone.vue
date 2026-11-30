<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/j/jrvrb6xtg.css';
import '../../css/z/zqmigyeqs.css';
import '../../css/p/pt-3kkb2k.css';
import '../../css/l/lyh8c17jd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="jrvrb6xtg"/><path class="zqmigyeqs"/><path class="pt-3kkb2k"/><path class="lyh8c17jd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:anchor-duotone" /></template>
