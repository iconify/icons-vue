<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/kxwwyqa6e.css';
import '../../css/g/gsh-v8b3h.css';
import '../../css/o/om1h6gbjj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="kxwwyqa6e"/><path class="gsh-v8b3h"/><path class="om1h6gbjj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:diskette" /></template>
