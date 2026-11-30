<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/ro602wbks.css';
import '../../css/p/pip6o0jix.css';
import '../../css/o/oz62puhki.css';
import '../../css/d/d_ii4bcca.css';
import '../../css/m/mytpkzbuv.css';
import '../../css/b/bv45j5bnw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ro602wbks"/><path class="ro602wbks"/><path class="pip6o0jix"/><path class="oz62puhki"/><path class="d_ii4bcca"/><path class="mytpkzbuv"/><path class="bv45j5bnw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:dice-duotone" /></template>
