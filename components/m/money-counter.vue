<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/a6hedgbvq.css';
import '../../css/h/h8ocd4bit.css';
import '../../css/f/fen8jv1af.css';
import '../../css/c/cg4mxub7l.css';
import '../../css/b/b7a7bu_nd.css';
import '../../css/p/p9kljjvxj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="a6hedgbvq"/><path class="h8ocd4bit"/><rect class="fen8jv1af"/><circle class="cg4mxub7l"/><circle class="b7a7bu_nd"/><circle class="p9kljjvxj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:money-counter" /></template>
