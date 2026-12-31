<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d5kwracmm.css';
import '../../css/a/a37dvjbxl.css';
import '../../css/l/l25vl-b9b.css';
import '../../css/t/tk7nb3bhw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="d5kwracmm"/><path class="a37dvjbxl"/><path class="l25vl-b9b"/><path class="tk7nb3bhw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:paraview-wordmark" /></template>
