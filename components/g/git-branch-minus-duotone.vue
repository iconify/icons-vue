<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/i/ioeul3y3v.css';
import '../../css/o/ogac021hk.css';
import '../../css/c/cz86owbqn.css';
import '../../css/e/er5zrh0nz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="ioeul3y3v"/><path class="ogac021hk"/><path class="cz86owbqn"/><path class="er5zrh0nz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:git-branch-minus-duotone" /></template>
