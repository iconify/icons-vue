<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bs7v_0w3j.css';
import '../../css/d/d9sq49bie.css';
import '../../css/c/clb76ac1b.css';
import '../../css/o/olu2wqbtj.css';
import '../../css/k/kguzoobxa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="bs7v_0w3j"/><path class="d9sq49bie"/><path class="clb76ac1b"/><path class="olu2wqbtj"/><path class="kguzoobxa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:projectidx" /></template>
