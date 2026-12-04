<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lwju5beco.css';
import '../../css/h/hdh5-55ob.css';
import '../../css/b/b6e1wzi2v.css';
import '../../css/t/tpo4a_bin.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":86,"height":86,"left":7,"top":7};
const content = `<rect class="lwju5beco"/><path class="hdh5-55ob"/><circle class="b6e1wzi2v"/><circle class="tpo4a_bin"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:tapetide-dark" /></template>
