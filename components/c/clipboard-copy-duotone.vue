<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hcy6nbc6c.css';
import '../../css/t/to9rd8bqg.css';
import '../../css/t/tn9ah2cql.css';
import '../../css/y/ys56h2boj.css';
import '../../css/o/odpajx3pd.css';
import '../../css/k/k-9tylaww.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="hcy6nbc6c"/><path class="to9rd8bqg"/><path class="to9rd8bqg"/><path class="tn9ah2cql"/><path class="ys56h2boj"/><path class="odpajx3pd"/><path class="k-9tylaww"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:clipboard-copy-duotone" /></template>
