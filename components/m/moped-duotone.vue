<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/v/v6kl_2bdt.css';
import '../../css/b/b5xdpxbsc.css';
import '../../css/f/f2el4db6m.css';
import '../../css/r/rz_fjsbrj.css';
import '../../css/a/akpa90bnu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="v6kl_2bdt"/><path class="b5xdpxbsc"/><path class="f2el4db6m"/><path class="rz_fjsbrj"/><path class="akpa90bnu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:moped-duotone" /></template>
