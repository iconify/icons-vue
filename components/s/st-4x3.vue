<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gb47v90gv.css';
import '../../css/f/fn4gezbzz.css';
import '../../css/g/ghzoiwbke.css';
import '../../css/h/hul4vv21f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="gb47v90gv"/><path class="fn4gezbzz"/><path class="ghzoiwbke"/><path class="hul4vv21f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:st-4x3" /></template>
