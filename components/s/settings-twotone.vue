<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/u3b1xccpd.css';
import '../../css/w/wm7i4wbqb.css';
import '../../css/a/a9bi9nfbc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u3b1xccpd"/><path class="wm7i4wbqb"/><path class="a9bi9nfbc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:settings-twotone" /></template>
