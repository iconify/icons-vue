<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/v/v-p6_sbhk.css';
import '../../css/j/jwsae5bjh.css';
import '../../css/b/bq4hfqbvh.css';
import '../../css/j/jjejchbem.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="v-p6_sbhk wm-k"/><path class="jwsae5bjh wm-a"/><path class="bq4hfqbvh wm-k"/><path class="jjejchbem wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:lamp-ceiling-sketch" /></template>
