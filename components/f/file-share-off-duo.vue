<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ia6180bor.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/qj4o45v7s.css';
import '../../css/u/u5yyu25eb.css';
import '../../css/d/de4j76vrj.css';
import '../../css/z/z62jm3bhu.css';
import '../../css/u/umdyzryrn.css';
import '../../css/g/g2q1g6bpj.css';
import '../../css/i/ikcfnfwke.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ia6180bor secondary"/><g class="dt0cm9dhy primary"><path class="qj4o45v7s"/><path class="u5yyu25eb"/><path class="de4j76vrj"/><path class="z62jm3bhu"/><path class="umdyzryrn"/><path class="g2q1g6bpj"/><path class="ikcfnfwke"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:file-share-off-duo" /></template>
