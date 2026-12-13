<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wr-9hsi8u.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/y-6ule63t.css';
import '../../css/a/aki8wbbny.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="secondary wr-9hsi8u"/><g class="dt0cm9dhy primary"><path class="y-6ule63t"/><path class="aki8wbbny"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:paypal-duo" /></template>
