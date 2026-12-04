<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nrj6p8qat.css';
import '../../css/w/w6bl3uf3s.css';
import '../../css/h/h5yttlbry.css';
import '../../css/p/pvvrmlbcj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="w6bl3uf3s"/><path class="h5yttlbry"/><rect class="pvvrmlbcj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide:bug-stop" /></template>
