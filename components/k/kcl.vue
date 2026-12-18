<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h3xfv2dgd.css';
import '../../css/z/zk19u0bsd.css';
import '../../css/b/bt7v1bbzz.css';
import '../../css/l/lvaylwpxr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="h3xfv2dgd"/><path class="zk19u0bsd"/><path class="bt7v1bbzz"/><path class="lvaylwpxr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:kcl" /></template>
