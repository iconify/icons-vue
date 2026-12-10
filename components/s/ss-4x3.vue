<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y5vgbcb_s.css';
import '../../css/y/yppwybb1q.css';
import '../../css/l/l5o_kbd6o.css';
import '../../css/d/d_pkdmb5q.css';
import '../../css/h/hmkugxtnl.css';
import '../../css/u/ur5lbrbnw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="y5vgbcb_s"/><path class="yppwybb1q"/><path class="l5o_kbd6o"/><path class="d_pkdmb5q"/><path class="hmkugxtnl"/><path class="ur5lbrbnw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:ss-4x3" /></template>
