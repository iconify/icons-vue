<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h01tyzbfu.css';
import '../../css/b/b0fbupqrb.css';
import '../../css/l/lv2rg8xpj.css';
import '../../css/n/n9mvhhbjy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="h01tyzbfu"><path class="b0fbupqrb"/><path class="lv2rg8xpj"/><path class="n9mvhhbjy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:inbox-favorite" /></template>
