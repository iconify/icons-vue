<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jx0p4fbya.css';
import '../../css/b/bbqwezapg.css';
import '../../css/g/gt0phzxpq.css';
import '../../css/s/szcq0abbq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="bbqwezapg"/><path class="gt0phzxpq"/><path class="szcq0abbq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:bag" /></template>
