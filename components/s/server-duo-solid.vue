<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zr9vd4-ii.css';
import '../../css/r/rz6qjlb0q.css';
import '../../css/r/rq7amjb3n.css';
import '../../css/s/sztf3vbbw.css';
import '../../css/h/hqpsfdb8u.css';
import '../../css/u/uuu185bli.css';
import '../../css/t/trzzzsbhs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="zr9vd4-ii"><path class="rz6qjlb0q"/><path class="rq7amjb3n"/></g><path class="sztf3vbbw"/><path class="hqpsfdb8u"/><path class="uuu185bli"/><path class="trzzzsbhs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:server-duo-solid" /></template>
