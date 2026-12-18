<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jx0p4fbya.css';
import '../../css/e/efjl3-b7x.css';
import '../../css/d/dk9kf9mrw.css';
import '../../css/f/fowo-6w1j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="efjl3-b7x"/><path class="dk9kf9mrw"/><path class="fowo-6w1j"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:collapse-left" /></template>
