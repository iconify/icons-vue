<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/mn6yiud7w.css';
import '../../css/c/cya2h9bxi.css';
import '../../css/g/gsl5knvuq.css';
import '../../css/x/x0wsovi5e.css';
import '../../css/l/le07nd5eu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="mn6yiud7w"/><path class="cya2h9bxi"/><path class="gsl5knvuq"/><path class="x0wsovi5e"/><path class="le07nd5eu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:bell-plus-filled" /></template>
