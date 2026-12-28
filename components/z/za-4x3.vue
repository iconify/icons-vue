<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/px05s2u1e.css';
import '../../css/k/kwsgq0bdo.css';
import '../../css/u/uz128obof.css';
import '../../css/q/qo29cqbay.css';
import '../../css/g/g3mrbhw6u.css';
import '../../css/v/v0v2prbbw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="px05s2u1e"/><path class="kwsgq0bdo"/><path class="uz128obof"/><path class="qo29cqbay"/><path class="g3mrbhw6u"/><path class="v0v2prbbw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:za-4x3" /></template>
